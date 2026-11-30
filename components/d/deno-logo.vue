<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/et1xnk89f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="et1xnk89f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:deno-logo" /></template>
