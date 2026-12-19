<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bqc-5qi1x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bqc-5qi1x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:database-cloud" /></template>
