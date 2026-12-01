<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k8myiig5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8myiig5y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:waterform-aqua-tower" /></template>
