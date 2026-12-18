<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zc7gyrblk.css';
import '../../css/m/maa6l_03k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zc7gyrblk"/><path class="maa6l_03k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:nft-contrast" /></template>
