<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcexr0o6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcexr0o6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-top-2" /></template>
