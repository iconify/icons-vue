<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kqc3btheb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kqc3btheb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-3" /></template>
