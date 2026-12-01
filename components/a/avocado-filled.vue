<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gj1v4gwdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gj1v4gwdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:avocado-filled" /></template>
