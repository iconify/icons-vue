<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c2ok8p9dn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c2ok8p9dn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-circle-plus" /></template>
