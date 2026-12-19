<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dls042ffm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dls042ffm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-open-thread-bound" /></template>
