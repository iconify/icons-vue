<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jouhnsyte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jouhnsyte"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:vignette-filled" /></template>
