<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b-e9q7nan.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b-e9q7nan"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bed-double-solid" /></template>
