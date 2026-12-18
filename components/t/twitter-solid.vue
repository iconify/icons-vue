<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y-pcuibji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y-pcuibji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitter-solid" /></template>
