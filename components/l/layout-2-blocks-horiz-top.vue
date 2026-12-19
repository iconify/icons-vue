<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r2t9zzb4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r2t9zzb4a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-blocks-horiz-top" /></template>
