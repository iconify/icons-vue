<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sn7_7dbur.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sn7_7dbur"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:receipt" /></template>
