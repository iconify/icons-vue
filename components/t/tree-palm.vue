<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqmbcrbtk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dqmbcrbtk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tree-palm" /></template>
