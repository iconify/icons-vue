<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ok6evz37v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ok6evz37v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-check" /></template>
