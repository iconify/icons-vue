<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/lk8hfxbzs.css';
import '../../css/g/g07lueb4z.css';
import '../../css/k/kjpdthdyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lk8hfxbzs"/><path class="g07lueb4z"/><path class="kjpdthdyl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:smartphone-user-round-duotone" /></template>
