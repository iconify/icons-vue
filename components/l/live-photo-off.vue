<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ot_kpt_vb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ot_kpt_vb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:live-photo-off" /></template>
