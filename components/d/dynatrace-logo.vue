<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xub8yobmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xub8yobmy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dynatrace-logo" /></template>
