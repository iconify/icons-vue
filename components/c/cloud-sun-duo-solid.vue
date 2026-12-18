<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dh6t4qb2w.css';
import '../../css/t/t5msbbc_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dh6t4qb2w"/><path class="t5msbbc_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-sun-duo-solid" /></template>
