<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o5g3h5tmx.css';
import '../../css/h/h0t-8ab3d.css';
import '../../css/v/v2syttbea.css';
import '../../css/z/zs0v8d5vm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="o5g3h5tmx"/><path class="h0t-8ab3d"/><path class="v2syttbea"/><path class="zs0v8d5vm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:lychee" /></template>
