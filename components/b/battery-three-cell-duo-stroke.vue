<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qi4iqdggy.css';
import '../../css/q/qyknklbbj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qi4iqdggy"/><path class="qyknklbbj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:battery-three-cell-duo-stroke" /></template>
