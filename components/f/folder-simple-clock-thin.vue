<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/guru-dkmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="guru-dkmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-simple-clock-thin" /></template>
