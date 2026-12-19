<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gjt6qj6fv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gjt6qj6fv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:font-family" /></template>
