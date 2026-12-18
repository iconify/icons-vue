<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vp313jgxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vp313jgxv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notion" /></template>
