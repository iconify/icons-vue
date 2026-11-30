<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rj32q2bnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rj32q2bnb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pentagon" /></template>
