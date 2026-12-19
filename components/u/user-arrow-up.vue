<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzk15ib2o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzk15ib2o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-arrow-up" /></template>
