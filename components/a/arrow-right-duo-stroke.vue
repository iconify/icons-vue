<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o1ti6sbhd.css';
import '../../css/b/bk82xdbyi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o1ti6sbhd"/><path class="bk82xdbyi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-right-duo-stroke" /></template>
