<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h3b-nuy6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h3b-nuy6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heading-6" /></template>
