<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q2yh_jbrs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q2yh_jbrs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-equal" /></template>
