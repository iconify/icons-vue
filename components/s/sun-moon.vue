<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oc-06j5rw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oc-06j5rw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-moon" /></template>
