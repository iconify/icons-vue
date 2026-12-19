<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sbs_rgbhs.css';
import '../../css/n/ngw_1yxcx.css';
import '../../css/d/d9fpbgyjb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="sbs_rgbhs"/><path class="ngw_1yxcx"/><path class="d9fpbgyjb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:etcd-wordmark" /></template>
