<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/enwossf3r.css';
import '../../css/y/ymmm4jbqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="enwossf3r"/><path class="ymmm4jbqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-circle-duo-solid" /></template>
