<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipc59fc5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ipc59fc5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitch" /></template>
