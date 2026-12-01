<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/un9fkbcgr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="un9fkbcgr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-number-5-filled" /></template>
