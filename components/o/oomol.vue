<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rkhoq2yln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rkhoq2yln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:oomol" /></template>
