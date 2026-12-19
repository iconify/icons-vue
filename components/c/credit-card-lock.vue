<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sihj53bki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sihj53bki"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:credit-card-lock" /></template>
