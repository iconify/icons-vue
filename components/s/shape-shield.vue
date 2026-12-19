<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oc_v4ebtt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oc_v4ebtt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-shield" /></template>
