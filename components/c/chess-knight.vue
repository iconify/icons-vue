<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kvk0atbxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kvk0atbxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chess-knight" /></template>
