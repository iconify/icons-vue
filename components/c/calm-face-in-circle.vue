<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj-y0hbki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="lj-y0hbki"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:calm-face-in-circle" /></template>
