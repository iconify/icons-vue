<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utw8hlbvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="utw8hlbvw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fire-extinguisher-gloss" /></template>
