<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t9l5hzb9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t9l5hzb9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wash-dry-dip-filled" /></template>
