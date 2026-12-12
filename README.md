import discord
import random
import os
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='$', intents=intents)

@bot.event
async def on_ready():
    print(f'Estamos logados como {bot.user}')

@bot.command()
async def hello(ctx):
    await ctx.send(f'Olá! eu sou um bot {bot.user}!')

@bot.command()
async def heh(ctx, count_heh = 5):
    await ctx.send("he" * count_heh)

Any = discord.File
images: Any 
meme1: Any

@bot.command()
async def meme(ctx):
    with open(images/meme1.png, 'rb') as f:
        picture = discord.File(f)
        await ctx.send(file=picture)

@bot.command()
async def residuos(ctx):
    await ctx.send("Resíduos são materiais ou substâncias que são descartados após o uso. Eles podem ser classificados em diferentes tipos, como resíduos sólidos, líquidos e gasosos. A gestão adequada dos resíduos é essencial para proteger o meio ambiente e a saúde pública.")
                   
@bot.command()
async def como_resiclar_plastico(ctx):
    await ctx.send("Lave os recipientes plásticos para remover resíduos de alimentos")


async def como_resiclar_vidro(ctx):
        await ctx.send("Verifique o símbolo de reciclagem no vidro para garantir que ele seja reciclável.")
