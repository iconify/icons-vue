<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fvp8qvq4o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fvp8qvq4o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-csv" /></template>
