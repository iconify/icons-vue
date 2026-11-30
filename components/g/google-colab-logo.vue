<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/de8xf1b2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="de8xf1b2m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-colab-logo" /></template>
