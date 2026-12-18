<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lzy6ztb_v.css';
import '../../css/x/xy2-lfb7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lzy6ztb_v"/><path class="xy2-lfb7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-down-duo-solid" /></template>
