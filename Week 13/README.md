# Week 13
### Video Link: https://vimeo.com/1254387078?share=copy&fl=sv&fe=ci
### Healthpack Script
using UnityEngine;

public class HealthPack : MonoBehaviour
{
    public PlayerHealth playerHealth;
    public AudioSource healSound;

    void Start()
    {
        GameObject player = GameObject.FindGameObjectWithTag("Player");

        playerHealth = player.GetComponent<PlayerHealth>();

        healSound = player.transform.Find("HealSound").GetComponent<AudioSource>();
    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Player"))
        {
            if (playerHealth.health < 100)
            {
                playerHealth.health = Mathf.Min(playerHealth.health + 10, 100);

                healSound.Play();
            }

            Destroy(gameObject);
        }
    }
}
### Camera Follow Script
using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    public Transform player;

    void LateUpdate()
    {
        if (player != null)
        {
            transform.position = new Vector3(
                player.position.x,
                player.position.y,
                transform.position.z
            );
        }
    }
}
### Healthpack Spawner Script
using UnityEngine;
using System.Collections;

public class HealthPackSpawner : MonoBehaviour
{
    public GameObject healthPackPrefab;

    public float spawnTime = 5f;
    public float spawnRadius = 5f;

    void Start()
    {
        StartCoroutine(SpawnHealthPacks());
    }

    IEnumerator SpawnHealthPacks()
    {
        while (true)
        {
            Vector2 randomPosition = Random.insideUnitCircle * spawnRadius;

            Vector3 spawnPosition = transform.position + new Vector3(
                randomPosition.x,
                randomPosition.y,
                0
            );

            Instantiate(healthPackPrefab, spawnPosition, Quaternion.identity);

            yield return new WaitForSeconds(spawnTime);
        }
    }
}
### NPC Dialogue Script
using UnityEngine;
using TMPro;

public class NPCDialogue : MonoBehaviour
{
    public GameObject dialogueBox;
    public TMP_Text dialogueText;
    public string dialogue;

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            dialogueBox.SetActive(true);
            dialogueText.text = dialogue;
        }
    }

    private void OnTriggerExit2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            dialogueBox.SetActive(false);
        }
    }
}
