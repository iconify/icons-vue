<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t_veq-bmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t_veq-bmy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-columns-right" /></template>
