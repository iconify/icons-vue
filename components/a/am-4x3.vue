<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/puxqgacyo.css';
import '../../css/n/nt6lb4a0w.css';
import '../../css/v/vuq4s9bmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="puxqgacyo"/><path class="nt6lb4a0w"/><path class="vuq4s9bmc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:am-4x3" /></template>
