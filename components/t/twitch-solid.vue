<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/devu871go.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="devu871go"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitch-solid" /></template>
