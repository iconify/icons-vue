<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sptzi-bsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sptzi-bsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:equals" /></template>
