<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq733cv-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="eq733cv-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tired-face-with-z-in-circle-outline" /></template>
