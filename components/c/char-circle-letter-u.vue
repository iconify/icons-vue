<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cg_xi5ghh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cg_xi5ghh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-u" /></template>
