<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e1nscwb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e1nscwb9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:font-color" /></template>
