<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tithynbve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tithynbve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-left-bar-2" /></template>
