<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvq_7gbqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvq_7gbqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:asterism" /></template>
