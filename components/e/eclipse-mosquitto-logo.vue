<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hg65434hn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hg65434hn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:eclipse-mosquitto-logo" /></template>
