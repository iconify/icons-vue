<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzknrxnlt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzknrxnlt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:person-walking-cane" /></template>
