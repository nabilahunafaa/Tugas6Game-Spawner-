using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Spawn : MonoBehaviour
{
    public GameObject Character;
    public Transform spawnposition;
    public Transform playerposition;

    [Header("Spawn Setting")]
    //delay digunakan perulangan pemanggilan spawner
    [SerializeField] protected float spawndelay = 2f;
    //waktu digunakan sebelum dipakai
    [SerializeField] protected float spawninterval = 3f;

    // Start is called before the first frame update
    void Start()
    {
        //1. function
        //2. waktudelay
        //3. waktu interval
        //digunakan khususu utnuk melakukan perulangan function
        InvokeRepeating(nameof(Spawner), spawndelay, spawninterval);
    }

    // Update is called once per frame
    void Spawner()
    {
        //punya 3 bagian 
        //1. object
        //2. posisi
        //3. rotasi
        Vector2 direction = new Vector2(playerposition.position.x + 10, playerposition.position.y);

        Instantiate(Character, direction, Quaternion.identity);
    }
}
