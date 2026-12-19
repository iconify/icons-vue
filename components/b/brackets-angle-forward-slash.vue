<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ii95x537u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ii95x537u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-angle-forward-slash" /></template>
