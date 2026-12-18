<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iutiehnit.css';
import '../../css/x/xfctsgb4i.css';
import '../../css/b/b0dxxcxea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iutiehnit"/><path class="xfctsgb4i"/><path class="b0dxxcxea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-three-solid" /></template>
