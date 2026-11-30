<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l17foqbdn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l17foqbdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zenn-logo-filled" /></template>
