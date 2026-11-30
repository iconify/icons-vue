<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/elahc4bll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="elahc4bll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:symfony-logo" /></template>
