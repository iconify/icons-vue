<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/b/br_q1mb5n.css';
import '../../css/d/dbkq9nbrm.css';
import '../../css/h/hlv4sl_6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="br_q1mb5n"/><path class="dbkq9nbrm"/><path class="hlv4sl_6g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:message-square-heart" /></template>
