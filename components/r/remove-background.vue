<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asfn_vbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asfn_vbae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:remove-background" /></template>
