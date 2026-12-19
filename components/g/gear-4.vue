<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/svit-bcbv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="svit-bcbv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear-4" /></template>
