<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p9hxitxyt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="p9hxitxyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:confused-face-in-circle-outline" /></template>
