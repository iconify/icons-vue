<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ix4-lmmbz.css';
import '../../css/u/us1c4ob9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ix4-lmmbz"/><path class="us1c4ob9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:discord-duo-solid" /></template>
