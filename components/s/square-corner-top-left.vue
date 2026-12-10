<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5esmabix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5esmabix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-corner-top-left" /></template>
