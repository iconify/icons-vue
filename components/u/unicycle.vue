<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ujojisb7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ujojisb7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:unicycle" /></template>
