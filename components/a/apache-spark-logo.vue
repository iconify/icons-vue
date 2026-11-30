<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ejr8iubau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ejr8iubau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-spark-logo" /></template>
