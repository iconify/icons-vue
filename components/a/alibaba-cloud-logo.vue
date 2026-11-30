<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pj4--h28e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pj4--h28e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alibaba-cloud-logo" /></template>
