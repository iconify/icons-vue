<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/you8tcc2o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="you8tcc2o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rancher-logo-filled" /></template>
