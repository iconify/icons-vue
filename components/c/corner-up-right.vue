<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n5dlm2b2a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n5dlm2b2a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-up-right" /></template>
