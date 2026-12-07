<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ao_6a9jhm.css';
import '../../css/q/qsgvu3bql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="ao_6a9jhm"/><path class="qsgvu3bql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:light-bulb-16" /></template>
