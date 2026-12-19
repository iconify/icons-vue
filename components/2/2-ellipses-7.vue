<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spml9tbfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="spml9tbfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses-7" /></template>
