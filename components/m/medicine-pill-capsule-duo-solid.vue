<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wm59drl3j.css';
import '../../css/l/li5mo_b1s.css';
import '../../css/c/c31g7hpmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm59drl3j"/><path class="li5mo_b1s"/><path class="c31g7hpmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medicine-pill-capsule-duo-solid" /></template>
