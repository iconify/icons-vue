<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pco04m16j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pco04m16j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:phone" /></template>
