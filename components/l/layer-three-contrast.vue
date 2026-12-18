<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dae7ifnrj.css';
import '../../css/b/bkn-7q-dd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dae7ifnrj"/><path class="bkn-7q-dd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-three-contrast" /></template>
