<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-dv986ze.css';
import '../../css/p/p596p2gka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-dv986ze"/><path class="p596p2gka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitter-duo-stroke" /></template>
