<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i672k2w9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":121,"height":28};
const content = `<path clip-rule="evenodd" class="i672k2w9i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:atomgit" /></template>
