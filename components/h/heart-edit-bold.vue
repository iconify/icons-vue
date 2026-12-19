<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aim399y1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aim399y1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:heart-edit-bold" /></template>
