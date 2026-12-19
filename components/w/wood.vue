<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e5b71hbva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e5b71hbva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wood" /></template>
