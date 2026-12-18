<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/czrmo5bbe.css';
import '../../css/m/mbypo5bdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="czrmo5bbe"/><path class="mbypo5bdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitch-contrast" /></template>
