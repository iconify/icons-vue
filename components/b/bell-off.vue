<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kk_-qdbqc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kk_-qdbqc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:bell-off" /></template>
