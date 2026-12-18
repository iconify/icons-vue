<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkfgyab7i.css';
import '../../css/e/ejaiyqb8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkfgyab7i"/><path class="ejaiyqb8u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus-square-duo-stroke" /></template>
