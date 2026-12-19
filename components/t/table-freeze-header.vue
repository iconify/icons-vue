<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-r9vlbve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-r9vlbve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-freeze-header" /></template>
