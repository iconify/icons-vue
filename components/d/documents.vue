<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q494o-xls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q494o-xls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:documents" /></template>
