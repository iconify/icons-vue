<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ozjce3ydu.css';
import '../../css/g/gkypcoxmf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ozjce3ydu"/><path class="gkypcoxmf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:star-duo-stroke" /></template>
