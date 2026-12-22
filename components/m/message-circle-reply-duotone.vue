<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/m/mgq4vebil.css';
import '../../css/o/owcrvxbsm.css';
import '../../css/w/w14jt1bbi.css';
import '../../css/u/un3d2ob5e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mgq4vebil"/><path class="owcrvxbsm"/><path class="w14jt1bbi"/><path class="un3d2ob5e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:message-circle-reply-duotone" /></template>
