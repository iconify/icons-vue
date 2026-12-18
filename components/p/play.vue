<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ovafcxpfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ovafcxpfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:play" /></template>
