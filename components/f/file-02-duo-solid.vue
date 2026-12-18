<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s063-uwug.css';
import '../../css/a/ald_0__xv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s063-uwug"/><path class="ald_0__xv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:file-02-duo-solid" /></template>
