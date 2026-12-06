# Week 12
### Video Link: https://vimeo.com/1253112758?share=copy&fl=sv&fe=ci
### Player Movement Script
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed;

    private float speedX = 0f;
    private float speedY = 0f;

    public Rigidbody2D rb;
    public SpriteRenderer spriteRenderer;

    public Sprite upSprite;
    public Sprite downSprite;
    public Sprite leftSprite;
    public Sprite rightSprite;

    public Transform firepoint;

    void Update()
    {
        Movement();
    }

    void FixedUpdate()
    {
        rb.linearVelocity = new Vector2(speedX, speedY);
    }

    void Movement()
    {
        // Horizontal Movement
        if (Keyboard.current.aKey.isPressed)
        {
            speedX = -moveSpeed;
            spriteRenderer.sprite = leftSprite;

            UpdateFirepoint("left");
        }
        else if (Keyboard.current.dKey.isPressed)
        {
            speedX = moveSpeed;
            spriteRenderer.sprite = rightSprite;

            UpdateFirepoint("right");
        }
        else
        {
            speedX = 0;
        }

        // Vertical Movement
        if (Keyboard.current.wKey.isPressed)
        {
            speedY = moveSpeed;
            spriteRenderer.sprite = upSprite;

            UpdateFirepoint("right");
        }
        else if (Keyboard.current.sKey.isPressed)
        {
            speedY = -moveSpeed;
            spriteRenderer.sprite = downSprite;

            UpdateFirepoint("left");
        }
        else
        {
            speedY = 0;
        }
    }
    void UpdateFirepoint(string direction)
    {
        if (direction == "right")
        {
            firepoint.localPosition = new Vector3(1f, -0.5f, 0f);
            firepoint.localRotation = Quaternion.Euler(0, 0, -90);
        }
        else if (direction == "left")
        {
            firepoint.localPosition = new Vector3(-1f, -0.5f, 0f);
            firepoint.localRotation = Quaternion.Euler(0, 0, 90);
        }
        
    }
}
### Bullet Script
using UnityEngine;
public class Bullet : MonoBehaviour
{
    public float speed = 10f;
    public float destroyTime = 3f;
    public Rigidbody2D rb;
    public int damage = 5;

    void Start()
    {
        rb.linearVelocity = transform.up * speed;
        Destroy(gameObject, destroyTime);
    }
      void Update()
    {
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Enemy"))
        {
            if (collision.TryGetComponent(out EnemyHealth enemyHealth))
            {
                enemyHealth.health -= damage;
                Destroy(gameObject);
            }
        }
    }
}
### Player Attack Script
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerAttack : MonoBehaviour
{
    

    public GameObject bulletPrefab;
    public Transform firepoint;

    public AudioSource shootingSound;

    public AmmoSystem ammoSystem;

    void Update()
    {
        if (Keyboard.current == null)
            return;

        Attack();
        Shoot();
    }

    void Attack()
    {
       
    }

    void Shoot()
    {
        if (Keyboard.current.fKey.wasPressedThisFrame)
        {
            if (ammoSystem.CanShoot())
            {
                Instantiate(bulletPrefab, firepoint.position, firepoint.rotation);

                ammoSystem.UseAmmo();

                shootingSound.Play();
            }
        }
    }
}
### Ammo Script
using UnityEngine;
using TMPro;
using System.Collections;

public class AmmoSystem : MonoBehaviour
{
    public int maxAmmo = 6;
    public int currentAmmo;

    public float reloadTime = 1.5f;

    public TMP_Text ammoText;
    public AudioSource reloadSound;

    public bool isReloading = false;

    void Start()
    {
        currentAmmo = maxAmmo;
        UpdateAmmoUI();
    }

    public bool CanShoot()
    {
        return currentAmmo > 0 && !isReloading;
    }

    public void UseAmmo()
    {
        currentAmmo--;
        UpdateAmmoUI();

        if (currentAmmo <= 0)
        {
            StartCoroutine(Reload());
        }
    }

    IEnumerator Reload()
    {
        isReloading = true;

        reloadSound.Play();
        ammoText.text = "Reloading...";

        yield return new WaitForSeconds(reloadTime);

        currentAmmo = maxAmmo;

        UpdateAmmoUI();

        isReloading = false;
    }

    void UpdateAmmoUI()
    {
        ammoText.text = "Ammo: " + currentAmmo + "/" + maxAmmo;
    }
}
### Enemy Health Script
using TMPro;
using UnityEngine;

public class EnemyHealth : MonoBehaviour
{
    public int health = 40;
    public TMP_Text healthText;

    public GameObject Enemy;
    public GameObject DefeatVFX;

    void Start()
    {
        healthText.text = "Health: " + health;
    }

    void Update()
    {
        if (health <= 0)
        {
            DefeatEnemy();
        }
        else
        {
            healthText.text = "Health: " + health;
        }
    }

    void DefeatEnemy()
    {
        
        Enemy.SetActive(false);
        DefeatVFX.SetActive(true);
    }
}

