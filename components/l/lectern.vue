<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/usy97s36a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usy97s36a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lectern" /></template>
