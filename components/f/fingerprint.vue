<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vlmv-wi7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vlmv-wi7k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:fingerprint" /></template>
