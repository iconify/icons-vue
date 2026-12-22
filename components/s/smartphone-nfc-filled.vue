<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxs96hbcc.css';
import '../../css/s/sl5xifo8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxs96hbcc"/><path class="sl5xifo8v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:smartphone-nfc-filled" /></template>
