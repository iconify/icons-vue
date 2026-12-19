<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k8xttpbpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8xttpbpj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-twotone" /></template>
