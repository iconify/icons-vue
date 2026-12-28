<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/saxjk4b3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":108.44,"height":193.85};
const content = `<path class="saxjk4b3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:parola" /></template>
