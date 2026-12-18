<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/c/c4wrk4btb.css';
import '../../css/n/nco88db1r.css';
import '../../css/n/nz-p0yb5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="c4wrk4btb"/><path class="nco88db1r"/></g><path class="nz-p0yb5f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-right-duo-solid" /></template>
