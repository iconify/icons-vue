<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpy784h0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="bpy784h0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:etcd" /></template>
