<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k1tk04bdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k1tk04bdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-arrow-right" /></template>
