
package com.example.luckyarcade

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.grid.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.*
import androidx.compose.ui.draw.*
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.*

private val Deep = Color(0xFF032B2A)
private val Panel = Color(0xFF075C4D)
private val Green = Color(0xFF16C982)
private val Gold = Color(0xFFFFC52F)
private val Cream = Color(0xFFFFE8A2)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { LuckyArcadeApp() }
    }
}

@Composable
fun LuckyArcadeApp() {
    var coins by remember { mutableIntStateOf(660) }
    var selected by remember { mutableStateOf("Slots") }
    var message by remember { mutableStateOf("Welcome! Your coins are for fun only.") }
    var dailyClaimed by remember { mutableStateOf(false) }
    var spins by remember { mutableIntStateOf(0) }

    MaterialTheme(colorScheme = darkColorScheme(
        background = Deep,
        surface = Panel,
        primary = Green,
        secondary = Gold
    )) {
        Column(
            Modifier.fillMaxSize().background(
                Brush.verticalGradient(
                    listOf(Color(0xFF001B20), Deep, Color(0xFF064C46))
                )
            )
        ) {
            Header(coins)

            JackpotPanel()

            Text(
                "SLOTS • VIRTUAL ARCADE",
                Modifier.fillMaxWidth().padding(12.dp),
                color = Color(0xFF8EF6E2),
                textAlign = TextAlign.Center,
                fontWeight = FontWeight.Black,
                fontSize = 17.sp
            )

            Box(Modifier.weight(1f)) {
                when (selected) {
                    "Slots" -> SlotsScreen(coins, { cost ->
                        if (coins < cost) {
                            message = "Not enough demo coins!"
                        } else {
                            val win = listOf(0, 0, 20, 40, 80, 150).random()
                            coins -= cost
                            coins += win
                            message = if (win == 0)
                                "No win this round. Try again!"
                            else "You won $win demo coins!"
                        }
                    }, message)

                    "Lucky Wheel" -> WheelScreen(
                        coins, spins, {
                            if (coins >= 50) {
                                val prize = listOf(0, 20, 50, 100, 200).random()
                                coins -= 50
                                coins += prize
                                spins++
                                message = "You won $prize demo coins!"
                            } else message = "Need 50 demo coins."
                        }, message
                    )

                    "Rewards" -> RewardsScreen(dailyClaimed) {
                        if (!dailyClaimed) {
                            coins += 100
                            dailyClaimed = true
                            message = "100 demo coins added!"
                        }
                    }

                    else -> InfoScreen(selected)
                }
            }

            NavigationBar(containerColor = Color(0xFF012D2B)) {
                listOf("Game", "Lucky Wheel", "Rewards", "Refer & Earn").forEach {
                    NavigationBarItem(
                        selected = selected == it ||
                            (selected == "Slots" && it == "Game"),
                        onClick = {
                            selected = if (it == "Game") "Slots" else it
                        },
                        icon = {
                            Icon(
                                when (it) {
                                    "Game" -> Icons.Default.Casino
                                    "Lucky Wheel" -> Icons.Default.Refresh
                                    "Rewards" -> Icons.Default.CardGiftcard
                                    else -> Icons.Default.Share
                                }, null
                            )
                        },
                        label = { Text(it, fontSize = 10.sp) }
                    )
                }
            }
        }
    }
}

@Composable
fun Header(coins: Int) {
    Row(
        Modifier.fillMaxWidth().padding(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text("👑 VIP 2", color = Gold, fontWeight = FontWeight.Bold)
        Spacer(Modifier.weight(1f))
        Text(
            "🪙 ${"%,d".format(coins)}",
            color = Color.White,
            fontSize = 21.sp,
            fontWeight = FontWeight.Black
        )
    }
}

@Composable
fun JackpotPanel() {
    Column(
        Modifier.fillMaxWidth()
            .padding(horizontal = 16.dp)
            .clip(RoundedCornerShape(16.dp))
            .background(Color(0xFF087C56))
            .border(2.dp, Gold, RoundedCornerShape(16.dp))
            .padding(16.dp)
    ) {
        Text("🏆 JACKPOT LOTTO", color = Gold, fontSize = 22.sp)
        Text("CURRENT DEMO JACKPOT", color = Color.White)
        Text("🪙 1,121,110", color = Gold, fontSize = 32.sp)
        Text("Virtual points only", color = Color.White)
    }
}

@Composable
fun SlotsScreen(
    coins: Int,
    onPlay: (Int) -> Unit,
    message: String
) {
    var bet by remember { mutableIntStateOf(10) }

    val games = listOf(
        "Wild Ape" to "🦍",
        "Gopnik" to "🎭",
        "Great Gold Grab" to "🤠",
        "Money Gaming" to "💵",
        "The Big Hit" to "🎯",
        "Wild Anubis" to "💀",
        "Baking Master" to "🧁",
        "Ganesh Gold" to "🐘",
        "Dark Hunting" to "🧛"
    )

    Column(Modifier.fillMaxSize()) {
        Text(
            "🎮 DEMO SLOTS     Balance: $coins",
            color = Gold,
            modifier = Modifier.padding(12.dp)
        )

        LazyVerticalGrid(
            columns = GridCells.Fixed(3),
            contentPadding = PaddingValues(10.dp),
            horizontalArrangement = Arrangement.spacedBy(8.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp),
            modifier = Modifier.weight(1f)
        ) {
            items(games.size) { index ->
                val game = games[index]
                Column(
                    Modifier.clip(RoundedCornerShape(12.dp))
                        .background(Color(0xFF075C4D))
                        .border(1.dp, Gold, RoundedCornerShape(12.dp))
                        .clickable { onPlay(bet) }
                        .padding(8.dp),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    Text("🔥 HOT", color = Gold)
                    Text(game.second, fontSize = 35.sp)
                    Text(
                        game.first,
                        color = Color.White,
                        fontWeight = FontWeight.Bold,
                        textAlign = TextAlign.Center
                    )
                    Text("PLAY", color = Cream)
                }
            }
        }

        Column(Modifier.padding(12.dp)) {
            Text("Choose demo bet", color = Color.White)

            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                listOf(10, 20, 50).forEach {
                    Button(onClick = { bet = it }) {
                        Text("$it")
                    }
                }
                Button(
                    onClick = { onPlay(bet) },
                    colors = ButtonDefaults.buttonColors(
                        containerColor = Gold
                    )
                ) {
                    Text("SPIN", color = Color.Black)
                }
            }

            Text(message, color = Cream)
        }
    }
}

@Composable
fun WheelScreen(
    coins: Int,
    spins: Int,
    onSpin: () -> Unit,
    message: String
) {
    Column(
        Modifier.fillMaxSize().padding(20.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("LUCKY WHEEL", color = Gold, fontSize = 28.sp)
        Text("🎡", fontSize = 120.sp)
        Text("Cost: 50 demo coins", color = Color.White)
        Button(onClick = onSpin) {
            Text("SPIN THE WHEEL")
        }
        Text(message, color = Cream)
        Text("Balance: $coins", color = Color.White)
    }
}

@Composable
fun RewardsScreen(
    claimed: Boolean,
    onClaim: () -> Unit
) {
    Column(
        Modifier.fillMaxSize().padding(20.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("🎁", fontSize = 80.sp)
        Text("DAILY REWARD", color = Gold, fontSize = 25.sp)
        Text("Claim 100 free demo coins", color = Color.White)

        Button(onClick = onClaim, enabled = !claimed) {
            Text(if (claimed) "CLAIMED" else "CLAIM REWARD")
        }

        Text("Virtual coins have no cash value.", color = Cream)
    }
}

@Composable
fun InfoScreen(screen: String) {
    Column(
        Modifier.fillMaxSize().padding(20.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("🎉", fontSize = 75.sp)
        Text(screen.uppercase(), color = Gold, fontSize = 25.sp)
        Text(
            "Virtual arcade demo. No real money or cash rewards.",
            color = Color.White,
            textAlign = TextAlign.Center
        )
    }
}
