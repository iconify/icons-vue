<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5_jk_bec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5_jk_bec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:salad" /></template>
