<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gjt5fyb1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gjt5fyb1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fluentd-logo" /></template>
