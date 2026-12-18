<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w0ls_nbuy.css';
import '../../css/n/nk3d5pbux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w0ls_nbuy"/><path class="nk3d5pbux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crown-winner-king-solid" /></template>
